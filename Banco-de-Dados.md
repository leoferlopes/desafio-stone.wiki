O banco de dados utilizado é o MySQL e o script utilizado na criação do banco e da tabela foi o seguinte:

```sql
-- MySQL Workbench Forward Engineering

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='TRADITIONAL,ALLOW_INVALID_DATES';

-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `mydb` DEFAULT CHARACTER SET utf8 ;
USE `mydb` ;

-- -----------------------------------------------------
-- Table `mydb`.`Invoice`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`Invoice` (
  `Id` INT(11) NOT NULL AUTO_INCREMENT,
  `CreatedAt` DATETIME NOT NULL,
  `ReferenceMonth` INT(11) NOT NULL,
  `ReferenceYear` INT(11) NOT NULL,
  `Document` VARCHAR(14) NOT NULL,
  `Description` VARCHAR(256) NULL,
  `Amount` DECIMAL(16,2) NULL,
  `IsActive` TINYINT NOT NULL,
  `DeactiveAt` DATETIME NULL,
  PRIMARY KEY (`Id`))
ENGINE = InnoDB;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;
```